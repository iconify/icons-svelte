<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v4jmx9w9l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v4jmx9w9l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-chevron-up-right-down-left" {...props}></Icon>
