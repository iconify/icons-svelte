<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ejf5xccwn.css';
import '../../css/q/qn-1hhb0u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ejf5xccwn"/><path class="qn-1hhb0u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:briefcase-job-solid" {...props}></Icon>
