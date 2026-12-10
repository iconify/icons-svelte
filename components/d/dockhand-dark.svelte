<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/af53s65se.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="af53s65se"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:dockhand-dark" {...props}></Icon>
