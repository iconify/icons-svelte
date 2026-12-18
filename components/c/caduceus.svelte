<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qcyh1mbvw.css';
import '../../css/w/w5pf9ro-j.css';
import '../../css/l/ldzs-osnf.css';
import '../../css/u/ur-nmlb2z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="qcyh1mbvw"/><line x1="12" x2="12" y1="5.5" y2="21.25"/><path class="w5pf9ro-j"/><circle class="ldzs-osnf"/><circle class="ur-nmlb2z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:caduceus" {...props}></Icon>
