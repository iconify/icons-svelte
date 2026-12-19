<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kjnh1mbna.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kjnh1mbna"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-network" {...props}></Icon>
