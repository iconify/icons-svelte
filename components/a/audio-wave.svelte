<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sjuv9tb1g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sjuv9tb1g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:audio-wave" {...props}></Icon>
