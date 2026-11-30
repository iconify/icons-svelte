<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cmgz3j4ee.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cmgz3j4ee"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:html5-logo" {...props}></Icon>
