<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ngk31pt0w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ngk31pt0w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:robot-framework-logo-filled" {...props}></Icon>
