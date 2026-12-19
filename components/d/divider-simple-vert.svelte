<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iq7pf9blg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iq7pf9blg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:divider-simple-vert" {...props}></Icon>
