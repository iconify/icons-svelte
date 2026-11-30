<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/z77zewv6g.css';
import '../../css/v/v7ly42b6b.css';
import '../../css/c/cyjaxsg7q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="z77zewv6g"/><path class="v7ly42b6b"/><path class="cyjaxsg7q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:subscript" {...props}></Icon>
