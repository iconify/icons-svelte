<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mnb0d3ibc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mnb0d3ibc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:verdaccio-logo" {...props}></Icon>
