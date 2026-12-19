<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g5g8djrwp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g5g8djrwp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-text-to-video" {...props}></Icon>
