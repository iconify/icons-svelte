<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mzo7ptp4t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mzo7ptp4t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-pile" {...props}></Icon>
