<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n_tvhdy1l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="n_tvhdy1l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:microsoftentraid" {...props}></Icon>
