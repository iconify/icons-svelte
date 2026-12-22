<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b-rd5vq8o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b-rd5vq8o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:loader-circle" {...props}></Icon>
