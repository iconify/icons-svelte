<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gvx7v2ynd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gvx7v2ynd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:knative-logo-filled" {...props}></Icon>
