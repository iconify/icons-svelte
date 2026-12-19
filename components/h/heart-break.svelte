<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mt7-xei-y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mt7-xei-y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:heart-break" {...props}></Icon>
