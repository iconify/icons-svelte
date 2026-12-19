<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kqc3btheb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kqc3btheb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:earth-3" {...props}></Icon>
