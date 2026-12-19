<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fng6irbns.css';
import '../../css/z/zoz3tlb8a.css';
import '../../css/y/y_l2wyb_w.css';
import '../../css/f/ft5dv1b6b.css';
import '../../css/g/gu4evdwni.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<mask id="SVGj6bAVq9j" width="24" height="24" x="0" y="0" maskUnits="userSpaceOnUse"><rect class="fng6irbns"/><path class="zoz3tlb8a"/><path class="y_l2wyb_w"/></mask><g mask="url(#SVGj6bAVq9j)" class="ft5dv1b6b"><path class="gu4evdwni"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:target-bold" {...props}></Icon>
