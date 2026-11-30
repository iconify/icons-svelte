<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jjmxp8gud.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jjmxp8gud"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:headless-ui-logo-filled" {...props}></Icon>
