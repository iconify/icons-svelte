<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qgtesgh9y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qgtesgh9y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:font-awesome-logo-filled" {...props}></Icon>
