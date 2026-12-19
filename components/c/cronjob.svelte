<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wr-eosm1s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wr-eosm1s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cronjob" {...props}></Icon>
