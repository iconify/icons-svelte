<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/ika4zzb5g.css';
import '../../css/s/syi0t-b2k.css';
import '../../css/n/nmgcracbs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ika4zzb5g"/><circle class="syi0t-b2k"/><path class="nmgcracbs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pump" {...props}></Icon>
