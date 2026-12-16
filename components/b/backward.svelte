<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bi3_pkbgn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bi3_pkbgn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:backward" {...props}></Icon>
