<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hiuceiben.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hiuceiben"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:vitest-logo" {...props}></Icon>
