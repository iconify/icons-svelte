<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l608c-brj.css';
import '../../css/w/wjzc_8bav.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l608c-brj"/><path class="wjzc_8bav"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:clock-duo-solid" {...props}></Icon>
