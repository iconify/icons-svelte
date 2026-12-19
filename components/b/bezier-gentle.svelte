<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a6e-7qk8b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a6e-7qk8b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bezier-gentle" {...props}></Icon>
