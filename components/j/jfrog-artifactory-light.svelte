<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vc18babii.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="vc18babii"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:jfrog-artifactory-light" {...props}></Icon>
