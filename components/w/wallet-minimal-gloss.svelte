<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pa46g0bel.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pa46g0bel"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:wallet-minimal-gloss" {...props}></Icon>
