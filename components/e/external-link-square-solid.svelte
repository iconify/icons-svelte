<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wjqyxhehu.css';
import '../../css/a/a72_vubwk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wjqyxhehu"/><path class="a72_vubwk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:external-link-square-solid" {...props}></Icon>
