<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tw7yk-jfh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tw7yk-jfh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:2-dots-lines-vert" {...props}></Icon>
