<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u23wp2bof.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u23wp2bof"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:loader-circle" {...props}></Icon>
