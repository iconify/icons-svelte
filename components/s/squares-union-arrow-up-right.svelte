<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p245slbgi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p245slbgi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:squares-union-arrow-up-right" {...props}></Icon>
