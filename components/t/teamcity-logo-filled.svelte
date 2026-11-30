<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x9q5x5rnr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x9q5x5rnr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:teamcity-logo-filled" {...props}></Icon>
