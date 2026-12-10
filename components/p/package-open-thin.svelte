<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b7xqqrb5v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="b7xqqrb5v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:package-open-thin" {...props}></Icon>
