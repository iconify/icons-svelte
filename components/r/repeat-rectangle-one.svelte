<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lwykvhbuw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lwykvhbuw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:repeat-rectangle-one" {...props}></Icon>
