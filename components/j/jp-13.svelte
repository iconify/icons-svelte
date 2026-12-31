<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bc1fd0lxe.css';
import '../../css/e/et9jo4i1e.css';
import '../../css/d/d3gelibxa.css';
import '../../css/r/rp5ps0bds.css';
import '../../css/a/af0wt8c9k.css';
import '../../css/n/n_v2qrbrd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<mask id="SVGqdEcMdXs"><circle class="bc1fd0lxe"/></mask><g mask="url(#SVGqdEcMdXs)"><path class="et9jo4i1e"/><path class="d3gelibxa"/><circle class="rp5ps0bds"/><circle class="af0wt8c9k"/><circle class="n_v2qrbrd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="circle-flags:jp-13" {...props}></Icon>
