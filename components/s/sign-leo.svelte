<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/togvxp0eq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="togvxp0eq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:sign-leo" {...props}></Icon>
