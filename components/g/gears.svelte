<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/ioz5ohwaj.css';
import '../../css/f/f6vzlwb3m.css';
import '../../css/b/buj3hz-6e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ioz5ohwaj"/><circle class="f6vzlwb3m"/><circle class="buj3hz-6e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:gears" {...props}></Icon>
