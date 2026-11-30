<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wicgzlb3l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wicgzlb3l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:storybook-logo-filled" {...props}></Icon>
