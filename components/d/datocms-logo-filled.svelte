<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qrbckab8q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qrbckab8q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:datocms-logo-filled" {...props}></Icon>
