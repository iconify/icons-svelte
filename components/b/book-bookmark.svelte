<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wc6s3abwq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wc6s3abwq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:book-bookmark" {...props}></Icon>
