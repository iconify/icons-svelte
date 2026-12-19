<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/svit-bcbv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="svit-bcbv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:gear-4" {...props}></Icon>
