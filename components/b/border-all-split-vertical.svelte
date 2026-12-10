<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cgrx9o5-t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cgrx9o5-t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:border-all-split-vertical" {...props}></Icon>
