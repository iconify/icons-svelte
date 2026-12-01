<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cfu3eimvj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cfu3eimvj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:gender-agender-filled" {...props}></Icon>
