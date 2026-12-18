<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/adnlp8-cy.css';
import '../../css/g/ghcgxl93r.css';
import '../../css/u/umzom8b6d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="adnlp8-cy"/><rect class="ghcgxl93r"/><line x1="8.5" x2="15.5" y1="17.5" y2="17.5"/><path class="umzom8b6d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:label-printer" {...props}></Icon>
