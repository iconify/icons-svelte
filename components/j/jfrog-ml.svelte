<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gpraa7bji.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="gpraa7bji"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:jfrog-ml" {...props}></Icon>
