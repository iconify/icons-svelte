<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/or01eebpa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="or01eebpa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mock-service-worker-logo-filled" {...props}></Icon>
