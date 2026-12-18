<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h01tyzbfu.css';
import '../../css/b/b0fbupqrb.css';
import '../../css/l/lv2rg8xpj.css';
import '../../css/n/n9mvhhbjy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="h01tyzbfu"><path class="b0fbupqrb"/><path class="lv2rg8xpj"/><path class="n9mvhhbjy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:inbox-favorite" {...props}></Icon>
