<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jgxsuob1r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jgxsuob1r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:circuit-capacitor-variable" {...props}></Icon>
