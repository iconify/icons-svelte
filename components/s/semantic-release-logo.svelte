<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l0-6u4bvu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l0-6u4bvu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:semantic-release-logo" {...props}></Icon>
