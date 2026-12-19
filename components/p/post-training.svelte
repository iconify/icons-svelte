<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ftwy3abqi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ftwy3abqi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:post-training" {...props}></Icon>
