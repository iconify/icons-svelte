<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/btua857bl.css';
import '../../css/g/g38jmdb2i.css';
import '../../css/z/z9yz8zbqp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="btua857bl"/><circle class="g38jmdb2i"/><path class="z9yz8zbqp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:route-check" {...props}></Icon>
