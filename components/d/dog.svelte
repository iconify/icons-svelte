<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/tnfiujkpj.css';
import '../../css/l/lldm9p3-m.css';
import '../../css/s/sg8kxys6c.css';
import '../../css/m/mmm3imb2l.css';
import '../../css/j/jfdnaug-c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tnfiujkpj"/><path class="lldm9p3-m"/><circle class="sg8kxys6c"/><circle class="mmm3imb2l"/><path class="jfdnaug-c"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:dog" {...props}></Icon>
