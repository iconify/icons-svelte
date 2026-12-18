<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/ht_9qxfyp.css';
import '../../css/v/vhvk-abib.css';
import '../../css/o/odrgdeb2c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ht_9qxfyp"/><rect class="vhvk-abib"/><path class="odrgdeb2c"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:toothpaste" {...props}></Icon>
