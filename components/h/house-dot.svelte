<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uztj4vb7k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uztj4vb7k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:house-dot" {...props}></Icon>
