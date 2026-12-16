<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aql-_cc2y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aql-_cc2y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:italic" {...props}></Icon>
