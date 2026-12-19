<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i00pgnb2m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i00pgnb2m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-corner-chevron-left" {...props}></Icon>
