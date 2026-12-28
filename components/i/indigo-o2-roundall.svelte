<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cgdf4uk0s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cgdf4uk0s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:indigo-o2-roundall" {...props}></Icon>
