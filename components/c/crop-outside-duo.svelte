<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r22w3hvjw.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/psxyxdb3a.css';
import '../../css/h/hyfp0p3mr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r22w3hvjw secondary"/><g class="dt0cm9dhy primary"><path class="psxyxdb3a"/><path class="hyfp0p3mr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:crop-outside-duo" {...props}></Icon>
