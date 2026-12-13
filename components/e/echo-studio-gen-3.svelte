<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tk0l8f9-y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tk0l8f9-y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:echo-studio-gen-3" {...props}></Icon>
