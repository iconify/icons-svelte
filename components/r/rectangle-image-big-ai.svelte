<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dyq9m06hi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dyq9m06hi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-image-big-ai" {...props}></Icon>
