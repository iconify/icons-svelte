<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f5rz94bfu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f5rz94bfu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:tickets-plane-gloss" {...props}></Icon>
