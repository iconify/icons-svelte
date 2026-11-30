<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tipv09ign.css';
import '../../css/i/ieax75b0p.css';
import '../../css/y/ymsjmsb1j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="tipv09ign"/><path class="ieax75b0p"/><path class="ymsjmsb1j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:list-filter-plus" {...props}></Icon>
