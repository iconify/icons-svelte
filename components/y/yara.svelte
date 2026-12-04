<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yu5m9lvki.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yu5m9lvki"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:yara" {...props}></Icon>
