<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ih6e3ih3i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ih6e3ih3i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:uranus" {...props}></Icon>
