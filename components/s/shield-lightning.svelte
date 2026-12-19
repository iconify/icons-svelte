<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bqun5qk9z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bqun5qk9z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shield-lightning" {...props}></Icon>
