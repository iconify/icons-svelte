<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xo_parbjk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xo_parbjk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:repeat" {...props}></Icon>
