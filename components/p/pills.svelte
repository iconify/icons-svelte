<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r1q9f8bra.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r1q9f8bra"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:pills" {...props}></Icon>
