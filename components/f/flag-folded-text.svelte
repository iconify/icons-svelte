<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/asoq-qq1c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="asoq-qq1c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:flag-folded-text" {...props}></Icon>
