<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p4n9w-bdh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p4n9w-bdh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-keyboard-close" {...props}></Icon>
