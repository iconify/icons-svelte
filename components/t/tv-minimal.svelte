<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/p/pqe--eb1i.css';
import '../../css/t/t7ij6cx3i.css';
import '../../css/g/g9ce37b4t.css';
import '../../css/f/fcv1zwxpy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="pqe--eb1i wm-shadow"/><path class="t7ij6cx3i wm-shadow"/><path class="g9ce37b4t"/><path class="fcv1zwxpy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:tv-minimal" {...props}></Icon>
