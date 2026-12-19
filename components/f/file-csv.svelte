<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fvp8qvq4o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fvp8qvq4o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-csv" {...props}></Icon>
