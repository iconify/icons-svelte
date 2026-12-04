<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s2y5qi8vy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s2y5qi8vy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg:sonatypenexus" {...props}></Icon>
