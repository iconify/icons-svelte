<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hnzh6cbnk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hnzh6cbnk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:menu-unfold-2" {...props}></Icon>
