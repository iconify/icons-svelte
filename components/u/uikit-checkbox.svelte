<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aae2e63iz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aae2e63iz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:uikit-checkbox" {...props}></Icon>
