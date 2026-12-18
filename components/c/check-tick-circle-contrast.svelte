<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oy3iymb7t.css';
import '../../css/p/p1rxw5qph.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oy3iymb7t"/><path class="p1rxw5qph"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:check-tick-circle-contrast" {...props}></Icon>
