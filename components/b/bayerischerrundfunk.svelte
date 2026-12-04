<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xmbg5nb7w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xmbg5nb7w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:bayerischerrundfunk" {...props}></Icon>
