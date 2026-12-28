<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jw1a2r8nn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="jw1a2r8nn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:sonarqubeserver-wordmark" {...props}></Icon>
