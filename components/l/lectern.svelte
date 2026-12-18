<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rb11tbdgv.css';
import '../../css/a/a_tm2cbqy.css';
import '../../css/i/ikxt0bcfk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rb11tbdgv"/><line x1="6" x2="18" y1="20.5" y2="20.5"/><path class="a_tm2cbqy"/><circle class="ikxt0bcfk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:lectern" {...props}></Icon>
