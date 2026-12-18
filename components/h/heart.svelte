<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f5djddbyb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f5djddbyb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:heart" {...props}></Icon>
