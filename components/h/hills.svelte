<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/podv6rudb.css';
import '../../css/s/srrh1bumu.css';
import '../../css/k/k-na7ntdr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="podv6rudb"/><path class="srrh1bumu"/><line x1="3" x2="21" y1="19.5" y2="19.5"/><circle class="k-na7ntdr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hills" {...props}></Icon>
