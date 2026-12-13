<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uo7cg_iad.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uo7cg_iad"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:microphone" {...props}></Icon>
