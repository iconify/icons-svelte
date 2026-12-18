<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/nle5sdbwf.css';
import '../../css/p/pm72gg10y.css';
import '../../css/y/y-md64m4m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="nle5sdbwf"/><path class="pm72gg10y"/><circle class="y-md64m4m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:table-tennis" {...props}></Icon>
