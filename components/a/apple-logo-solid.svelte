<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ilbfrvekt.css';
import '../../css/u/u3ujv5bux.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ilbfrvekt"/><path class="u3ujv5bux"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:apple-logo-solid" {...props}></Icon>
