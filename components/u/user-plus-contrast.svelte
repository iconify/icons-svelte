<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zr9vd4-ii.css';
import '../../css/u/urcel6bca.css';
import '../../css/z/zhfa24-yc.css';
import '../../css/b/bjvb6n2no.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="zr9vd4-ii"><path class="urcel6bca"/><path class="zhfa24-yc"/></g><path class="bjvb6n2no"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:user-plus-contrast" {...props}></Icon>
