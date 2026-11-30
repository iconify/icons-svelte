<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/oaqm0ub5a.css';
import '../../css/n/nkhp61bbn.css';
import '../../css/b/b58isb55w.css';
import '../../css/y/y8oec2o9p.css';
import '../../css/o/ot8yzyb7e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="oaqm0ub5a"/><path class="nkhp61bbn"/><path class="b58isb55w"/><path class="y8oec2o9p"/><path class="ot8yzyb7e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:book-type-duotone" {...props}></Icon>
