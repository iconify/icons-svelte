<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fgcxdtbbp.css';
import '../../css/i/i61kclfsq.css';
import '../../css/m/mqjut-bqd.css';
import '../../css/o/obw-yub7h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fgcxdtbbp"/><path class="i61kclfsq"/><path class="mqjut-bqd"/><path class="obw-yub7h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:filter-horizontal-solid" {...props}></Icon>
