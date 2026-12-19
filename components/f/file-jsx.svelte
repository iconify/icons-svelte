<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y9q5qhr4x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y9q5qhr4x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-jsx" {...props}></Icon>
