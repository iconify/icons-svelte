<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gql_xgbsl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gql_xgbsl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:computer-arrow-down" {...props}></Icon>
