<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qhusheb8u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qhusheb8u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:brand-google-gemini" {...props}></Icon>
