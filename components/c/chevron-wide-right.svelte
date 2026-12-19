<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gf5owubaf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gf5owubaf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-wide-right" {...props}></Icon>
