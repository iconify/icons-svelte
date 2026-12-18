<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jwzt44d_l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="jwzt44d_l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:atlassian-statuspage-dark" {...props}></Icon>
