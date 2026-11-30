<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xjkvod1pt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xjkvod1pt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:apache-cordova-logo" {...props}></Icon>
