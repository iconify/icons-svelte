<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n-st9t4pd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n-st9t4pd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:footprints" {...props}></Icon>
