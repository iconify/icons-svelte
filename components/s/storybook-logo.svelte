<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hk_3jehra.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hk_3jehra"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:storybook-logo" {...props}></Icon>
