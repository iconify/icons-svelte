<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/obm3q9bdi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="obm3q9bdi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:mood-tongue-filled" {...props}></Icon>
