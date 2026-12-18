<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/df85bh6pq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="df85bh6pq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:chevron-up-small" {...props}></Icon>
