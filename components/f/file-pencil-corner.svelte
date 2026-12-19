<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o-qpr0q8o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o-qpr0q8o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-pencil-corner" {...props}></Icon>
