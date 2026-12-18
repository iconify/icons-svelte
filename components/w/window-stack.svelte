<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/pv8jb9byl.css';
import '../../css/o/og69p5b5f.css';
import '../../css/r/rbcxy1rao.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="pv8jb9byl"/><line x1="3" x2="14" y1="13.5" y2="13.5"/><path class="og69p5b5f"/><path class="rbcxy1rao"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:window-stack" {...props}></Icon>
