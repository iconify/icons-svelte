<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yyvj_zbqj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yyvj_zbqj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:ghost-2" {...props}></Icon>
