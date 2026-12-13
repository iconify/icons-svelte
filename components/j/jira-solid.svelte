<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ejg_bnbcy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ejg_bnbcy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:jira-solid" {...props}></Icon>
