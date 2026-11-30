<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/atwtoe16g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="atwtoe16g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:asteroid-juno" {...props}></Icon>
