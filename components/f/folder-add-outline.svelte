<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/ardcibbvo.css';
import '../../css/v/vhwjgtp8v.css';
import '../../css/d/dtglbib6d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ardcibbvo"/><path class="vhwjgtp8v"/><path class="dtglbib6d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:folder-add-outline" {...props}></Icon>
