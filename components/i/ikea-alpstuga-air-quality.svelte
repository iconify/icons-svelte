<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s3j6uciac.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s3j6uciac"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:ikea-alpstuga-air-quality" {...props}></Icon>
